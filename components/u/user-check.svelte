<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/asig6ik6d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="asig6ik6d"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:user-check" {...props}></Icon>
