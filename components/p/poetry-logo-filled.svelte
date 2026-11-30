<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/huzipe3pp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="huzipe3pp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:poetry-logo-filled" {...props}></Icon>
