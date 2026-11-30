<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j01lu-cnd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="j01lu-cnd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:postgresql-logo" {...props}></Icon>
