<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/m/mwsz6v-yn.css';
import '../../css/k/kqazvfb_u.css';
import '../../css/y/yydu3qbdn.css';
import '../../css/r/rsrhfac5n.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="mwsz6v-yn"/><path class="kqazvfb_u"/><path class="yydu3qbdn"/><path class="rsrhfac5n"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:lock-slash-twotone" {...props}></Icon>
