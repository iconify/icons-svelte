<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/v8-dobm9w.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":255.58,"height":290.11,"top":-1.43};
const content = `<path class="v8-dobm9w"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="thesvg:csharp" {...props}></Icon>
