<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nhsq8b_ih.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="nhsq8b_ih"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:tensorflow-logo" {...props}></Icon>
