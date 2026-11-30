<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pj462h3ih.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pj462h3ih"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:doctrine-logo-filled" {...props}></Icon>
