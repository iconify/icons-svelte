<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/k69y_xvrz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="k69y_xvrz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon-plain:wails-wordmark" {...props}></Icon>
