<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/k/k5t4u-boh.css';
import '../../css/e/eb1vgebrr.css';
import '../../css/y/y0btbbciq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="k5t4u-boh"/><path class="eb1vgebrr"/><path class="y0btbbciq"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:clipboard-export" {...props}></Icon>
