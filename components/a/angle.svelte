<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zsqmf9ztm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zsqmf9ztm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:angle" {...props}></Icon>
