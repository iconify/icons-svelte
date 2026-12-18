<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/e/e-n3tbcai.css';
import '../../css/p/pbt-lbf5t.css';
import '../../css/l/l4-xfachy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="e-n3tbcai"/><path class="pbt-lbf5t"/><path class="l4-xfachy"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:superscript" {...props}></Icon>
