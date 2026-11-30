<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zqq5oobqn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zqq5oobqn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:payload-cms-logo-filled" {...props}></Icon>
