<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sggzfb1qo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":209,"height":209};
const content = `<path class="sggzfb1qo"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="thesvg-color:blockstream-dark" {...props}></Icon>
