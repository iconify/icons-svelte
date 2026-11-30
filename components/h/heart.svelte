<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/edgh1u02t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="edgh1u02t"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:heart" {...props}></Icon>
