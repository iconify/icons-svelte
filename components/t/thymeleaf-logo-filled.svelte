<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vnucx9b9h.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vnucx9b9h"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:thymeleaf-logo-filled" {...props}></Icon>
