<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bf2rdacsp.css';
import '../../css/z/zz-w2pxls.css';
import '../../css/d/df966acmv.css';
import '../../css/v/v8ujd-b0z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bf2rdacsp wm-k"/><path class="wm-a zz-w2pxls"/><path class="df966acmv wm-a"/><path class="v8ujd-b0z wm-a"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons-bauhaus:citrus" {...props}></Icon>
