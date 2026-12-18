<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/se-x178ei.css';
import '../../css/c/cya0-hbjh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="se-x178ei"/><path class="cya0-hbjh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:upload-up-contrast" {...props}></Icon>
