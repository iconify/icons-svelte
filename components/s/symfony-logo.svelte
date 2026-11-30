<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/elahc4bll.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="elahc4bll"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:symfony-logo" {...props}></Icon>
