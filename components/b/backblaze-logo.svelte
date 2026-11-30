<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mmr68nbur.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mmr68nbur"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:backblaze-logo" {...props}></Icon>
