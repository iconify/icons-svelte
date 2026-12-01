<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/p36-y2bei.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="p36-y2bei"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:id-badge-filled" {...props}></Icon>
