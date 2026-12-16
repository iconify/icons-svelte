<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tcbnmlbum.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="tcbnmlbum"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:upload-cloud" {...props}></Icon>
