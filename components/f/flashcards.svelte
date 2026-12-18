<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/l/lrwkgsbgk.css';
import '../../css/a/ac6metorv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="lrwkgsbgk"/><path class="ac6metorv"/><line x1="6.5" x2="11" y1="11.5" y2="11.5"/><line x1="6.5" x2="14.5" y1="15" y2="15"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:flashcards" {...props}></Icon>
