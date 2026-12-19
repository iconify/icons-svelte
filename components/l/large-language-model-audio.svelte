<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/n9r_1_bed.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="n9r_1_bed"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:large-language-model-audio" {...props}></Icon>
