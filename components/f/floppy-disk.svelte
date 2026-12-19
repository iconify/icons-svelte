<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dfx1b9bat.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dfx1b9bat"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:floppy-disk" {...props}></Icon>
