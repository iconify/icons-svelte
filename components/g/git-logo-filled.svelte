<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zix80_7tt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zix80_7tt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:git-logo-filled" {...props}></Icon>
