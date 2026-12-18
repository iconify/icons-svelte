<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/j/j15wkkbtj.css';
import '../../css/u/u8u2oywgs.css';
import '../../css/z/zbuci3brz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="j15wkkbtj"/><rect class="u8u2oywgs"/><rect class="zbuci3brz"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:git-stash" {...props}></Icon>
