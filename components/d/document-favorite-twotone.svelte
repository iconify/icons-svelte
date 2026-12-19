<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/v/vrqe1fbxi.css';
import '../../css/n/noyz8j3kg.css';
import '../../css/f/fv9shdboc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="vrqe1fbxi"/><path class="noyz8j3kg"/><path class="fv9shdboc"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:document-favorite-twotone" {...props}></Icon>
