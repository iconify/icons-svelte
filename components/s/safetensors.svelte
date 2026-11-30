<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/ynbjbz30f.css';
import '../../css/r/rw9gvcbmy.css';
import '../../css/z/zy-_e1rgw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":16,"height":16};
const content = `<path class="ynbjbz30f"/><path class="rw9gvcbmy"/><path class="zy-_e1rgw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="material-icon-theme:safetensors" {...props}></Icon>
