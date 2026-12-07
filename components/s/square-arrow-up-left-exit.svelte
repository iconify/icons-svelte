<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/srlmxbc6b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="srlmxbc6b"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:square-arrow-up-left-exit" {...props}></Icon>
