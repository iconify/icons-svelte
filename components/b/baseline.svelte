<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pg5k8-_bx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pg5k8-_bx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:baseline" {...props}></Icon>
