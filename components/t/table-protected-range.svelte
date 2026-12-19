<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/upmgz8b5l.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="upmgz8b5l"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:table-protected-range" {...props}></Icon>
