<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nwrpj9b0i.css';
import '../../css/v/v4t3l6h1j.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":16,"height":16};
const content = `<path class="nwrpj9b0i"/><path clip-rule="evenodd" class="v4t3l6h1j"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qlementine-icons:ui-panel-left-expand-16" {...props}></Icon>
