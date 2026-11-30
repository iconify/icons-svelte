<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tn4kzzq2a.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="tn4kzzq2a"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:jsdelivr-logo" {...props}></Icon>
