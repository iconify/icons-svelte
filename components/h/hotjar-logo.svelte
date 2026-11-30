<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vsqv0jopo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vsqv0jopo"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:hotjar-logo" {...props}></Icon>
