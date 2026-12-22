<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xn5eo9bqs.css';
import '../../css/k/kq0926b8r.css';
import '../../css/u/u8un38hrb.css';
import '../../css/f/fj9on1b8k.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="xn5eo9bqs"><path class="kq0926b8r"/><path class="u8un38hrb"/><path class="fj9on1b8k"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="matita:mails" {...props}></Icon>
