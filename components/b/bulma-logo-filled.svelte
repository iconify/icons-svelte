<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/ciu_9h7aj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ciu_9h7aj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:bulma-logo-filled" {...props}></Icon>
