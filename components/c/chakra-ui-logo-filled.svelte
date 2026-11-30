<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/u3aqqzh7q.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="u3aqqzh7q"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:chakra-ui-logo-filled" {...props}></Icon>
