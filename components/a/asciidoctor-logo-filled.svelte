<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/e6y6clyto.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="e6y6clyto"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:asciidoctor-logo-filled" {...props}></Icon>
