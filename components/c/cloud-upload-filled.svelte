<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kk1m1lwlp.css';
import '../../css/v/va5sox33o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kk1m1lwlp"/><path class="va5sox33o"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:cloud-upload-filled" {...props}></Icon>
