<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mfx1ci0kg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mfx1ci0kg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:download-cloud" {...props}></Icon>
