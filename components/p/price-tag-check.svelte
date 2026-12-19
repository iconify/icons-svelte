<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/a/at67n8c8z.css';
import '../../css/m/mel9sac3j.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="at67n8c8z"/><path class="mel9sac3j"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="siunta:price-tag-check" {...props}></Icon>
