<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vnv13ie2e.css';
import '../../css/y/yw4k30waf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vnv13ie2e"/><path class="yw4k30waf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:file-contrast" {...props}></Icon>
