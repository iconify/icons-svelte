<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j-euh_b9c.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="j-euh_b9c"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:radix-ui-logo" {...props}></Icon>
