<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/b_05v5idz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="b_05v5idz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:localsend-logo-filled" {...props}></Icon>
