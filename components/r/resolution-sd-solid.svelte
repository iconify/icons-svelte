<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/b_auptbnk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="b_auptbnk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:resolution-sd-solid" {...props}></Icon>
