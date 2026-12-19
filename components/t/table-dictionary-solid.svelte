<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xzyi4pb0l.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xzyi4pb0l"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:table-dictionary-solid" {...props}></Icon>
