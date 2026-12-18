<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/h01tyzbfu.css';
import '../../css/z/zm128cb7e.css';
import '../../css/v/v8lf3zj9o.css';
import '../../css/g/gezw-qv1v.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="h01tyzbfu"><path class="zm128cb7e"/><path class="v8lf3zj9o"/><path class="gezw-qv1v"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:document-favorite-2" {...props}></Icon>
