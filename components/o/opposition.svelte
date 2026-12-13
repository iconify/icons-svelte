<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/akp1ykboc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="akp1ykboc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:opposition" {...props}></Icon>
