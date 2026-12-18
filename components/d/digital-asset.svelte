<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/b/b-n8jybyg.css';
import '../../css/h/h1vqvkbur.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="b-n8jybyg"/><path class="h1vqvkbur"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:digital-asset" {...props}></Icon>
