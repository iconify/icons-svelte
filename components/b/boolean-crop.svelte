<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/ml5m_cckp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ml5m_cckp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:boolean-crop" {...props}></Icon>
