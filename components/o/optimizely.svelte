<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ft5dv1b6b.css';
import '../../css/u/u9hbox-0q.css';
import '../../css/j/ji3j3fb1x.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":83,"height":83};
const content = `<g class="ft5dv1b6b"><path class="u9hbox-0q"/><path class="ji3j3fb1x"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="thesvg-color:optimizely" {...props}></Icon>
