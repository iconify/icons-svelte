<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vm1097bkz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vm1097bkz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:cachyos-logo" {...props}></Icon>
