<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/md4jpyb0f.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="md4jpyb0f"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:markdown-logo" {...props}></Icon>
