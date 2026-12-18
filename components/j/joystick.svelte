<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/m/mt0mtjbtc.css';
import '../../css/d/dnz45mmtj.css';
import '../../css/b/bnlrkh8tu.css';
import '../../css/s/s8uosgbvs.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="mt0mtjbtc"/><path class="dnz45mmtj"/><path class="bnlrkh8tu"/><path class="s8uosgbvs"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:joystick" {...props}></Icon>
