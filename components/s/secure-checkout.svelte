<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/z/zn5kni54f.css';
import '../../css/p/pxch3kb2s.css';
import '../../css/n/no56ixb2g.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="zn5kni54f"/><rect class="pxch3kb2s"/><path class="no56ixb2g"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="siunta:secure-checkout" {...props}></Icon>
