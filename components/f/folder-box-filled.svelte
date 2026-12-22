<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lv2v9yoxf.css';
import '../../css/a/aerxhgbpi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="lv2v9yoxf"/><path class="aerxhgbpi"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:folder-box-filled" {...props}></Icon>
