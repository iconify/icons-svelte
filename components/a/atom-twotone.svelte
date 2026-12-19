<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/r/r9cjmwpnb.css';
import '../../css/n/n52mgrb1s.css';
import '../../css/a/aduzuqbhm.css';
import '../../css/b/btqvctb1d.css';
import '../../css/u/umftouben.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="r9cjmwpnb"/><g class="n52mgrb1s"><path class="aduzuqbhm"/><path class="btqvctb1d"/><path class="umftouben"/></g></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:atom-twotone" {...props}></Icon>
