<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/v3ti81bdc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="v3ti81bdc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:kotlin-logo-filled" {...props}></Icon>
