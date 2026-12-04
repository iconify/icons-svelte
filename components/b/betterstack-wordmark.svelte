<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/b3wwn-boh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="b3wwn-boh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon:betterstack-wordmark" {...props}></Icon>
