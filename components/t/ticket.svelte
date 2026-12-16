<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/v3h3g3b7h.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="v3h3g3b7h"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:ticket" {...props}></Icon>
