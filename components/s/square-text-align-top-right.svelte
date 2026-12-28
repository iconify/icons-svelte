<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gu5f5v_ls.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gu5f5v_ls"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:square-text-align-top-right" {...props}></Icon>
