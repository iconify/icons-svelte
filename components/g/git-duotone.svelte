<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xquqwlb6u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="primary xquqwlb6u"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:git-duotone" {...props}></Icon>
