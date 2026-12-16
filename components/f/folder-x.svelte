<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/uzlvbq1zw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="uzlvbq1zw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="hugeicons:folder-x" {...props}></Icon>
