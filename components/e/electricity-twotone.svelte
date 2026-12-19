<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/g/gouorhbpk.css';
import '../../css/s/sjnf2lbzb.css';
import '../../css/k/k0ahquc6m.css';
import '../../css/f/ftebvotus.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="gouorhbpk"/><path class="sjnf2lbzb"/><path class="k0ahquc6m"/><path class="ftebvotus"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:electricity-twotone" {...props}></Icon>
