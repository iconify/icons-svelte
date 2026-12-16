<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zy2crhb_u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zy2crhb_u"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:airplay" {...props}></Icon>
