<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xnq1o_bpc.css';
import '../../css/d/ddgtwsbhb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wm-k xnq1o_bpc"/><path class="ddgtwsbhb wm-k"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons-bauhaus:pretzel" {...props}></Icon>
