<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lboueccoq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="lboueccoq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon:pestphp-wordmark" {...props}></Icon>
