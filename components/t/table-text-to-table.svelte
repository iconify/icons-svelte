<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/n8mi_jbxn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="n8mi_jbxn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:table-text-to-table" {...props}></Icon>
