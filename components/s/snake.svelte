<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/w_-kamd2p.css';
import '../../css/c/cr7vx_bsf.css';
import '../../css/h/hy0cu_rbb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="w_-kamd2p wm-k"/><path class="cr7vx_bsf wm-k"/><path class="hy0cu_rbb wm-k"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons-bauhaus:snake" {...props}></Icon>
