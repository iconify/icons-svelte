<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/a2qamux9v.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="a2qamux9v"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:dashboard-4" {...props}></Icon>
