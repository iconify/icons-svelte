<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/d141nubij.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="d141nubij"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:cocoapods-logo-filled" {...props}></Icon>
