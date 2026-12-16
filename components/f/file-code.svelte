<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/osghigqwn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="osghigqwn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:file-code" {...props}></Icon>
