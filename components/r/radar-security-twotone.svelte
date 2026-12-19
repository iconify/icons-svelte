<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/a/axoimmbrt.css';
import '../../css/o/oh4mirbli.css';
import '../../css/o/o77615sih.css';
import '../../css/r/r05sl3b2b.css';
import '../../css/k/kogwo5buu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="axoimmbrt"/><path class="oh4mirbli"/><path class="o77615sih"/><path class="r05sl3b2b"/><path class="kogwo5buu"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:radar-security-twotone" {...props}></Icon>
