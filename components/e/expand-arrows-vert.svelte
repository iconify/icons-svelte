<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lxrtxc-yk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lxrtxc-yk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:expand-arrows-vert" {...props}></Icon>
