<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/f/fdzt86qqp.css';
import '../../css/n/nmh7n9b1f.css';
import '../../css/e/er3jnsbeo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="fdzt86qqp"/><path class="nmh7n9b1f"/><path class="nmh7n9b1f"/><path class="er3jnsbeo"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:note-remove-bold" {...props}></Icon>
