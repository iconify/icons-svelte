<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/c5h-et_kz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="c5h-et_kz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:folder-closed-solid" {...props}></Icon>
