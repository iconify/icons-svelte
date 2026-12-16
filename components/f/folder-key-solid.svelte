<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/ozhyq6_4u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ozhyq6_4u"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:folder-key-solid" {...props}></Icon>
