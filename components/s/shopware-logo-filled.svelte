<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/eq3d2pbmn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="eq3d2pbmn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:shopware-logo-filled" {...props}></Icon>
