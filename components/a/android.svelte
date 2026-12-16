<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/g7h54uu_u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="g7h54uu_u"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:android" {...props}></Icon>
