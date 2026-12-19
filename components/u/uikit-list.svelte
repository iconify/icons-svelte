<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/z55ec5bnz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="z55ec5bnz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:uikit-list" {...props}></Icon>
