<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/i/il0z-40xd.css';
import '../../css/t/tk4h36tad.css';
import '../../css/p/pbttw0y_d.css';
import '../../css/j/jq_nu4tdo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="il0z-40xd"/><path class="tk4h36tad"/><path class="pbttw0y_d"/><path class="jq_nu4tdo"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:backward-5-seconds-broken" {...props}></Icon>
