<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/d94jg8kkz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="d94jg8kkz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:sharex-logo-filled" {...props}></Icon>
