<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/ezqvk3veo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ezqvk3veo"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:openbao-logo-filled" {...props}></Icon>
