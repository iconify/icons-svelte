<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xn5eo9bqs.css';
import '../../css/i/igop85bke.css';
import '../../css/c/c8wgeybks.css';
import '../../css/v/vlm2vvbto.css';
import '../../css/h/h7ubydxwg.css';
import '../../css/p/paf68q_vh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="xn5eo9bqs"><path class="igop85bke"/><path class="c8wgeybks"/><path class="vlm2vvbto"/><path class="h7ubydxwg"/><path class="paf68q_vh"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="matita:list-ordered" {...props}></Icon>
