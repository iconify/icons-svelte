<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qw-adbc0o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="qw-adbc0o"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:tool-case-filled" {...props}></Icon>
