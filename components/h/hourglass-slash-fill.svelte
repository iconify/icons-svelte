<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/x7jv81ysx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="x7jv81ysx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:hourglass-slash-fill" {...props}></Icon>
