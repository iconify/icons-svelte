<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xq_fx23tf.css';
import '../../css/s/sjt3-1y4v.css';
import '../../css/l/lra7arbiy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":640,"height":480};
const content = `<path class="xq_fx23tf"/><path class="sjt3-1y4v"/><path class="lra7arbiy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="flag:vc-4x3" {...props}></Icon>
