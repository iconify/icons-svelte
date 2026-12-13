<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/o_ydxebqw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="o_ydxebqw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:hard-drive-alert-solid" {...props}></Icon>
