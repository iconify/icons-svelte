<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/k5y_holpr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":102.6,"height":144};
const content = `<path clip-rule="evenodd" class="k5y_holpr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="thesvg-color:typesafe-ai-dark" {...props}></Icon>
