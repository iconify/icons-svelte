<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/l6kbbtu7z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="l6kbbtu7z"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:qr-solid" {...props}></Icon>
