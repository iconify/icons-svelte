<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/du9hc2bgt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="du9hc2bgt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:localxpose-logo" {...props}></Icon>
