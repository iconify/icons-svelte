<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/du30j7y0z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="du30j7y0z"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:codio-logo-filled" {...props}></Icon>
