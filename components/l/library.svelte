<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/b/b6p5wc26z.css';
import '../../css/x/x_scr9bfj.css';
import '../../css/n/nmr-0dzyp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="b6p5wc26z"/><path class="x_scr9bfj"/><path class="nmr-0dzyp"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:library" {...props}></Icon>
