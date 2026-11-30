<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/b5h5v7zeu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="b5h5v7zeu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:fastly-logo-filled" {...props}></Icon>
