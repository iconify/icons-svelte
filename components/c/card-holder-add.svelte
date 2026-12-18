<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/t/twby8mlgl.css';
import '../../css/h/hgi9a9biu.css';
import '../../css/h/hex-qkmfl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="twby8mlgl"/><path class="hgi9a9biu"/><path class="hex-qkmfl"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:card-holder-add" {...props}></Icon>
