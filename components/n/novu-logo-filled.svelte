<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/ymv-1pbsw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ymv-1pbsw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:novu-logo-filled" {...props}></Icon>
