<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lxp9k7bae.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lxp9k7bae"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:heading" {...props}></Icon>
