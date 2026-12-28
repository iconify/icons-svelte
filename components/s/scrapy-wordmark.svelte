<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/au1qmcb9t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="au1qmcb9t"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon:scrapy-wordmark" {...props}></Icon>
