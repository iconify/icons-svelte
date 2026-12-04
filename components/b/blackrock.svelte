<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/g4w1-cc-y.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":152,"height":22};
const content = `<path class="g4w1-cc-y"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="thesvg-color:blackrock" {...props}></Icon>
