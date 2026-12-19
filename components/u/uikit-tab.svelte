<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rgd2wvbpp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="rgd2wvbpp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:uikit-tab" {...props}></Icon>
