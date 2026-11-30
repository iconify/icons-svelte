<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/h2kxg6bol.css';
import '../../css/t/t9rglm8cj.css';
import '../../css/m/msugu3b0q.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="h2kxg6bol"/><path class="t9rglm8cj"/><path class="msugu3b0q"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:mic-vocal" {...props}></Icon>
