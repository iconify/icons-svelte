<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/m/m-c6nlbiz.css';
import '../../css/n/n52mgrb1s.css';
import '../../css/p/pwd56nvnv.css';
import '../../css/l/lil8b2mzo.css';
import '../../css/g/g61emccqb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="m-c6nlbiz"/><g class="n52mgrb1s"><path class="pwd56nvnv"/><path class="lil8b2mzo"/><path class="g61emccqb"/></g></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:home-hashtag-twotone" {...props}></Icon>
