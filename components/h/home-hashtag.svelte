<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/m/m-c6nlbiz.css';
import '../../css/p/pwd56nvnv.css';
import '../../css/l/lil8b2mzo.css';
import '../../css/g/g61emccqb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="m-c6nlbiz"/><path class="pwd56nvnv"/><path class="lil8b2mzo"/><path class="g61emccqb"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:home-hashtag" {...props}></Icon>
