<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/n/ngscdw6ji.css';
import '../../css/n/n2blw13hs.css';
import '../../css/v/vtm4_ibzg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ngscdw6ji"/><path class="n2blw13hs"/><path class="vtm4_ibzg"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:user-check" {...props}></Icon>
