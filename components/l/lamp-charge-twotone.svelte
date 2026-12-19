<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/d/dbrlx4buh.css';
import '../../css/z/zpqjvyjjs.css';
import '../../css/o/ohz1ypbli.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="dbrlx4buh"/><path class="zpqjvyjjs"/><path class="ohz1ypbli"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:lamp-charge-twotone" {...props}></Icon>
